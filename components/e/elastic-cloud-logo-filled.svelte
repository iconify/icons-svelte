<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qmj2ss35o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qmj2ss35o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:elastic-cloud-logo-filled" {...props}></Icon>
