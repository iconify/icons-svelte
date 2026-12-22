<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ers6yypmz.css';
import '../../css/g/g7g7jygva.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ers6yypmz"/><path class="g7g7jygva"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:smartphone-user-round-filled" {...props}></Icon>
