<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/grdeaybfn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="grdeaybfn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:instatus-logo" {...props}></Icon>
