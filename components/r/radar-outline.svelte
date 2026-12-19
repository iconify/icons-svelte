<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m_n2tibla.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m_n2tibla"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:radar-outline" {...props}></Icon>
