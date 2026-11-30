<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aq-cflzyy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aq-cflzyy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:google-tag-manager-logo" {...props}></Icon>
