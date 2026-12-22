<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mgnz_ntng.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mgnz_ntng"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:nano-xno" {...props}></Icon>
