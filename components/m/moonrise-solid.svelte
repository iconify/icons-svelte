<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g_85mmbff.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g_85mmbff"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:moonrise-solid" {...props}></Icon>
