<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vou9n_hhk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vou9n_hhk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-circle-triangle-line" {...props}></Icon>
