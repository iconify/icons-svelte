<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zzi_4bc9n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zzi_4bc9n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tag-2-bold" {...props}></Icon>
