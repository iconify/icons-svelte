<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uux50rbqe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uux50rbqe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-circle-left-bold" {...props}></Icon>
