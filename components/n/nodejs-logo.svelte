<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l3m_4swdj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l3m_4swdj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nodejs-logo" {...props}></Icon>
