<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fobfeccgu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="fobfeccgu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:circle-list-filled" {...props}></Icon>
