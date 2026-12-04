<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pnp7p-ftn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pnp7p-ftn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:filaman" {...props}></Icon>
