<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v994uh-zj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v994uh-zj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:webdriverio-logo-filled" {...props}></Icon>
