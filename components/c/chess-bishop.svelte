<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u-_8dzm_c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u-_8dzm_c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:chess-bishop" {...props}></Icon>
