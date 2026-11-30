<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/y_0803bnr.css';
import '../../css/n/n_sq8uh7x.css';
import '../../css/t/twav53byr.css';
import '../../css/y/ymqlmabed.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="y_0803bnr"/><path class="y_0803bnr"/><path class="n_sq8uh7x"/><path class="twav53byr"/><path class="ymqlmabed"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:message-circle-text-duotone" {...props}></Icon>
