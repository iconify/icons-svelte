<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/joxc28x4e.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mh7uisbqy.css';
import '../../css/a/aazgmfb5j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="joxc28x4e secondary"/><g class="dt0cm9dhy primary"><path class="mh7uisbqy"/><path class="aazgmfb5j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:play-story-duo" {...props}></Icon>
