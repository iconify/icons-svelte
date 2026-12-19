<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ofq9asjba.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ofq9asjba"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:home-bold" {...props}></Icon>
