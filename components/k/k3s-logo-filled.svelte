<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x37zz4bjw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x37zz4bjw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:k3s-logo-filled" {...props}></Icon>
