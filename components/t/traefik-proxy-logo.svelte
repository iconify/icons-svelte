<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dbasvbkbw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dbasvbkbw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:traefik-proxy-logo" {...props}></Icon>
