<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uyn8g40xg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="uyn8g40xg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:house-plus-center-filled" {...props}></Icon>
