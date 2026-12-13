<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ozxdl-ybp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ozxdl-ybp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:phone-check-solid" {...props}></Icon>
