<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/exiyjccmn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="exiyjccmn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:user-question-mark-filled" {...props}></Icon>
