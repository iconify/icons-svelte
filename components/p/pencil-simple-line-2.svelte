<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qua9aiz2r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qua9aiz2r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:pencil-simple-line-2" {...props}></Icon>
