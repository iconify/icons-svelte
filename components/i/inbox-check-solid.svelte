<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wa_05fb6l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wa_05fb6l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:inbox-check-solid" {...props}></Icon>
