<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rftd37bmo.css';
import '../../css/c/cw3rrginz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="rftd37bmo"/><path class="cw3rrginz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:clipboard-check-duo-solid" {...props}></Icon>
