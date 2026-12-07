<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x_b-qibpi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="x_b-qibpi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="reicon:vs-code" {...props}></Icon>
