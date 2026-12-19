<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nfxo9q3qm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nfxo9q3qm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:maximize-4-bold" {...props}></Icon>
