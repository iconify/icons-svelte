<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dg19h8b1l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dg19h8b1l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:optuna-logo" {...props}></Icon>
