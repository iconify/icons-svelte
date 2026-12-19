<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tfp1m_unf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tfp1m_unf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-square-left-bold" {...props}></Icon>
