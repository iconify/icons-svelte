<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/naijyp_2j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="naijyp_2j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:panel-right" {...props}></Icon>
