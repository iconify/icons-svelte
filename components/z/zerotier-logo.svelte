<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n7v6scnjs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n7v6scnjs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:zerotier-logo" {...props}></Icon>
