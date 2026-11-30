<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/irxv68bua.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="irxv68bua"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:xmpp-logo-filled" {...props}></Icon>
