<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bv-fxlbnk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bv-fxlbnk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:angular-logo-filled" {...props}></Icon>
