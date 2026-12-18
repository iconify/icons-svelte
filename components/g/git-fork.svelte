<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f2hyaab2l.css';
import '../../css/p/pmgxe6ilg.css';
import '../../css/l/lrr9i7btz.css';
import '../../css/u/u68hhbb6z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="f2hyaab2l"/><circle class="pmgxe6ilg"/><circle class="lrr9i7btz"/><path class="u68hhbb6z"/><line x1="12" x2="12" y1="11.5" y2="16.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:git-fork" {...props}></Icon>
