<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n_-ci0baa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n_-ci0baa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:attach-square-bold" {...props}></Icon>
