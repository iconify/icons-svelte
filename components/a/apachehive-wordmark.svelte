<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/apwdv_bao.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="apwdv_bao"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:apachehive-wordmark" {...props}></Icon>
