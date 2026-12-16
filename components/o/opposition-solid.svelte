<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u-wg_vo6e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u-wg_vo6e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:opposition-solid" {...props}></Icon>
