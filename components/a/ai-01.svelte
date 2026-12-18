<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/emrr_8bmj.css';
import '../../css/q/q1cx0fbip.css';
import '../../css/t/thma_tblk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="emrr_8bmj"/><path class="q1cx0fbip"/><path class="thma_tblk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:ai-01" {...props}></Icon>
