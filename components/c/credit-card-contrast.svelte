<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x8d4_kbqb.css';
import '../../css/t/t0dwagwpv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x8d4_kbqb"/><path class="t0dwagwpv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:credit-card-contrast" {...props}></Icon>
