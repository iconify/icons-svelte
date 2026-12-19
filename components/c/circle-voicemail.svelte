<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kkve9wb8g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kkve9wb8g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-voicemail" {...props}></Icon>
