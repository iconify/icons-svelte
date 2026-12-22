<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n7i7fjbvi.css';
import '../../css/i/iztq0oz9j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n7i7fjbvi"/><path clip-rule="evenodd" class="iztq0oz9j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:map-pinned-filled" {...props}></Icon>
