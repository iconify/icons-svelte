<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tfsp-thgl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tfsp-thgl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:asciinema-logo" {...props}></Icon>
