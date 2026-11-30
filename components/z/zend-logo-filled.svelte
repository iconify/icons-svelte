<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nord2e6eb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nord2e6eb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:zend-logo-filled" {...props}></Icon>
