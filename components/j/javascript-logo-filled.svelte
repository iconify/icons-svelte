<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/agbr7hzvk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="agbr7hzvk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:javascript-logo-filled" {...props}></Icon>
