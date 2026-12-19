<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k0f0evrrw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k0f0evrrw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-up-right" {...props}></Icon>
