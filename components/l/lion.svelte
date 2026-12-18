<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/s0uh7kvqu.css';
import '../../css/y/y9l4gd35k.css';
import '../../css/y/yq6q8ktmy.css';
import '../../css/z/zyr0wjjtc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s0uh7kvqu"/><circle class="y9l4gd35k"/><circle class="yq6q8ktmy"/><path class="zyr0wjjtc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:lion" {...props}></Icon>
