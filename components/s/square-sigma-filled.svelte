<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bnjx5gvoo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="bnjx5gvoo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:square-sigma-filled" {...props}></Icon>
