<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pfw6ibcnp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pfw6ibcnp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server-user" {...props}></Icon>
