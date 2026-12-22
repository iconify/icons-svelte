<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lups49g3r.css';
import '../../css/z/zq9e9mbye.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lups49g3r"/><path class="zq9e9mbye"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:mail-question-mark-filled" {...props}></Icon>
