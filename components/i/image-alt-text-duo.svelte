<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jdu6p6bsz.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/o9hhfhb2z.css';
import '../../css/w/wdh-ts3gg.css';
import '../../css/z/zknkt558b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jdu6p6bsz secondary"/><g class="dt0cm9dhy primary"><path class="o9hhfhb2z"/><path class="wdh-ts3gg"/><path class="zknkt558b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:image-alt-text-duo" {...props}></Icon>
