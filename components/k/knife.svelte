<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fkp01ub0o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fkp01ub0o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:knife" {...props}></Icon>
