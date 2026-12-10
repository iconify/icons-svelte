<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jz3aueb9n.css';
import '../../css/j/j2blrcb3s.css';
import '../../css/f/fu6x5wb-m.css';
import '../../css/b/btnjj_bne.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="jz3aueb9n"/><circle class="j2blrcb3s"/><circle class="fu6x5wb-m"/><path class="btnjj_bne"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:tr-4x3" {...props}></Icon>
