<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hb_2xbbks.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="hb_2xbbks"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:square-text-align-middle-center-filled" {...props}></Icon>
