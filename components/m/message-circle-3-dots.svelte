<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hkqtzccth.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hkqtzccth"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-3-dots" {...props}></Icon>
