<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m5vurebru.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xz--4oblu.css';
import '../../css/z/z6l4fsg8q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m5vurebru secondary"/><g class="dt0cm9dhy primary"><path class="xz--4oblu"/><path class="z6l4fsg8q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:flutter-duo" {...props}></Icon>
