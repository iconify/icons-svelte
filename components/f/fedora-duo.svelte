<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a950dcc7p.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bta7z7b6i.css';
import '../../css/s/sr3a9wtqy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a950dcc7p secondary"/><g class="dt0cm9dhy primary"><path class="bta7z7b6i"/><path class="sr3a9wtqy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:fedora-duo" {...props}></Icon>
