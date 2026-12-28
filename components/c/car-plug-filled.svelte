<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nheivtu0l.css';
import '../../css/v/v_nwa2baj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nheivtu0l"/><path clip-rule="evenodd" class="v_nwa2baj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:car-plug-filled" {...props}></Icon>
