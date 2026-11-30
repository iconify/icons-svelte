<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fqppp2i2y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="fqppp2i2y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:square-text-align-top-right-filled" {...props}></Icon>
