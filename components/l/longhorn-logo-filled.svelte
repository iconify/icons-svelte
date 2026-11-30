<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b0z_7v6dv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b0z_7v6dv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:longhorn-logo-filled" {...props}></Icon>
