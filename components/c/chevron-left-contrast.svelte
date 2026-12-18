<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pqhnoywqv.css';
import '../../css/b/bwl880mzl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pqhnoywqv"/><path class="bwl880mzl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-left-contrast" {...props}></Icon>
