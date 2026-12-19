<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yrd3dd15l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yrd3dd15l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:corner-fat-right-up" {...props}></Icon>
