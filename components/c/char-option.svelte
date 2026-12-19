<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tzgu6_ewy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tzgu6_ewy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-option" {...props}></Icon>
