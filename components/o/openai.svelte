<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dv-uk5lik.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dv-uk5lik"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="reicon:openai" {...props}></Icon>
