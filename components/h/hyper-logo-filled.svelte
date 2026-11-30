<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s39mewpwx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s39mewpwx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hyper-logo-filled" {...props}></Icon>
