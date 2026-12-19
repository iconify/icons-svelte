<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o9e_zzbki.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cc259hf5x.css';
import '../../css/l/lxptztjln.css';
import '../../css/o/o9yajcqzd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o9e_zzbki secondary"/><g class="dt0cm9dhy primary"><path class="cc259hf5x"/><path class="lxptztjln"/><path class="o9yajcqzd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:stairs-up-duo" {...props}></Icon>
