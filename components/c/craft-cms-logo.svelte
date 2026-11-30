<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xdi56sjuk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xdi56sjuk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:craft-cms-logo" {...props}></Icon>
