<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tltsv_bbc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tltsv_bbc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="struq:collapse" {...props}></Icon>
