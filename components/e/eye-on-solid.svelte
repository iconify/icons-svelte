<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fykecccob.css';
import '../../css/r/rgbgd3bes.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fykecccob"/><path clip-rule="evenodd" class="rgbgd3bes"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:eye-on-solid" {...props}></Icon>
