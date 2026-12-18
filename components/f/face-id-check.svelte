<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vlwvoq9lo.css';
import '../../css/o/od9q59bcy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vlwvoq9lo"/><line x1="9" x2="9" y1="8.5" y2="10"/><line x1="15" x2="15" y1="8.5" y2="10"/><path class="od9q59bcy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:face-id-check" {...props}></Icon>
