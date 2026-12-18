<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/ob79i14fj.css';
import '../../css/f/fv__c-z_n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ob79i14fj"/><path class="fv__c-z_n"/><line x1="11.5" x2="11.5" y1="5.25" y2="7"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cap" {...props}></Icon>
