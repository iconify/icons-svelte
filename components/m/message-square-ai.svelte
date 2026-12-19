<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z_omj5b5w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z_omj5b5w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-ai" {...props}></Icon>
