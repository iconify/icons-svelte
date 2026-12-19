<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/x/xm9rke1pr.css';
import '../../css/x/xak9q5bda.css';
import '../../css/c/cvj4qwjqw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="xm9rke1pr"/><path class="xak9q5bda"/><path class="cvj4qwjqw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:trello-broken" {...props}></Icon>
