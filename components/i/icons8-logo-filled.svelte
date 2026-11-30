<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qv-y_yb8a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qv-y_yb8a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:icons8-logo-filled" {...props}></Icon>
