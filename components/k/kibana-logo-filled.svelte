<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o1f7_odif.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o1f7_odif"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:kibana-logo-filled" {...props}></Icon>
