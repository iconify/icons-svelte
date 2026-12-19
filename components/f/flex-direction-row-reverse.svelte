<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mtb47bcnh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mtb47bcnh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flex-direction-row-reverse" {...props}></Icon>
