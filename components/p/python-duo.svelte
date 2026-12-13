<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rkjulacva.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/idcy18b1a.css';
import '../../css/s/s3azmuboo.css';
import '../../css/b/beipi3i_n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rkjulacva secondary"/><g class="dt0cm9dhy primary"><path class="idcy18b1a"/><path class="s3azmuboo"/><path class="beipi3i_n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:python-duo" {...props}></Icon>
