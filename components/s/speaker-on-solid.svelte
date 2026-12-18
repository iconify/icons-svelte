<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/opkiv2bbw.css';
import '../../css/r/r_t2okfoh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="opkiv2bbw"/><path clip-rule="evenodd" class="r_t2okfoh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:speaker-on-solid" {...props}></Icon>
