<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hu7nugbad.css';
import '../../css/n/nhkuhvizk.css';
import '../../css/k/kuqojuhvb.css';
import '../../css/k/k-auuuq0o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hu7nugbad"/><path class="nhkuhvizk"/><path clip-rule="evenodd" class="kuqojuhvb"/><path clip-rule="evenodd" class="k-auuuq0o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:photo-image-plus-duo-stroke" {...props}></Icon>
