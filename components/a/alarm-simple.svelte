<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d7z5v5b_v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d7z5v5b_v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:alarm-simple" {...props}></Icon>
