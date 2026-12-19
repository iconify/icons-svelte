<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hy6wjvbam.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hy6wjvbam"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:folder-outline" {...props}></Icon>
