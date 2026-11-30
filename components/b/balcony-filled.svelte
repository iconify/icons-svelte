<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vf7_o8btk.css';
import '../../css/f/fqwic9wue.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="vf7_o8btk"/><path class="fqwic9wue"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:balcony-filled" {...props}></Icon>
