<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/myko9cb-d.css';
import '../../css/z/z6f3ps9tf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="myko9cb-d"/><path class="z6f3ps9tf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:paperclip-vertical-duo-stroke" {...props}></Icon>
