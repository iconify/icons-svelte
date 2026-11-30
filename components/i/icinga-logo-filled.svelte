<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pw5p9ma0n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pw5p9ma0n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:icinga-logo-filled" {...props}></Icon>
