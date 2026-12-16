<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vlmv-wi7k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vlmv-wi7k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:fingerprint" {...props}></Icon>
