<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ien5i_ber.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ien5i_ber"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sailsjs-logo-filled" {...props}></Icon>
