<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wrcck2n3f.css';
import '../../css/t/tloh6rb2d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wrcck2n3f"/><path class="tloh6rb2d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:upload-bar-up-solid" {...props}></Icon>
