<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/ae9hytb0m.css';
import '../../css/f/fzpfdxbxc.css';
import '../../css/s/s9d8c4bsj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ae9hytb0m"/><line x1="15.25" x2="8.75" y1="8.75" y2="15.25"/><circle class="fzpfdxbxc"/><path class="s9d8c4bsj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:loan-plus" {...props}></Icon>
