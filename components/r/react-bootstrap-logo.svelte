<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vxqozhbnq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vxqozhbnq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:react-bootstrap-logo" {...props}></Icon>
