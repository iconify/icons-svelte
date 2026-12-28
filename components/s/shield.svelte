<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mg7k9r0to.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mg7k9r0to"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:shield" {...props}></Icon>
