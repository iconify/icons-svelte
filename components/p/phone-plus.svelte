<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dhk_49s_j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dhk_49s_j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:phone-plus" {...props}></Icon>
