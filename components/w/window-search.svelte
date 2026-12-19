<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dwl3m_bju.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dwl3m_bju"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-search" {...props}></Icon>
