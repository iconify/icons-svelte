<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zhv48rbtm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="zhv48rbtm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:badge-question-mark-filled" {...props}></Icon>
