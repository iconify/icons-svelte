<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ijgvmkbsm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ijgvmkbsm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:quarto-logo" {...props}></Icon>
