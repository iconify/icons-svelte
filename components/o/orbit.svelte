<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/e-2-i017w.css';
import '../../css/g/go_2147iz.css';
import '../../css/t/tqx6waccs.css';
import '../../css/u/unw9rnyok.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="e-2-i017w"/><path class="go_2147iz"/><circle class="tqx6waccs"/><path class="unw9rnyok"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:orbit" {...props}></Icon>
