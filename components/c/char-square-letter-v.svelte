<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kktlj_bxv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kktlj_bxv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-v" {...props}></Icon>
