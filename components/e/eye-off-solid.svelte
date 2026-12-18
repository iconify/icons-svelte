<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rr_s9zbpz.css';
import '../../css/d/d1w_m5bmr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="rr_s9zbpz"/><path class="d1w_m5bmr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:eye-off-solid" {...props}></Icon>
