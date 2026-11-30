<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tijrvz8hk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tijrvz8hk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:polymer-project-logo-filled" {...props}></Icon>
