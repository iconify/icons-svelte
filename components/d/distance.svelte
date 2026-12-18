<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kyf5vvbjd.css';
import '../../css/i/ic-z17z0g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kyf5vvbjd"/><line x1="6" x2="18" y1="17.5" y2="17.5"/><path class="ic-z17z0g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:distance" {...props}></Icon>
