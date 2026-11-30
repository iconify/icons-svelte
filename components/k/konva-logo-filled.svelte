<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ygnu6ibgb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ygnu6ibgb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:konva-logo-filled" {...props}></Icon>
