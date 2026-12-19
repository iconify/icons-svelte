<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mp57mcckb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mp57mcckb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-image-arrow-left" {...props}></Icon>
