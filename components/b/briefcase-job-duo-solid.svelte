<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rfmrssbbf.css';
import '../../css/p/p96x_c7ow.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rfmrssbbf"/><path clip-rule="evenodd" class="p96x_c7ow"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:briefcase-job-duo-solid" {...props}></Icon>
