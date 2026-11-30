<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uejge0m_n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uejge0m_n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:artix-linux-logo-filled" {...props}></Icon>
