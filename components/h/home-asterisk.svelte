<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v3a2vtxim.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v3a2vtxim"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:home-asterisk" {...props}></Icon>
