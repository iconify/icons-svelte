<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ytl_-8axx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ytl_-8axx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:translate" {...props}></Icon>
