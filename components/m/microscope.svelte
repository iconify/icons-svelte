<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xzy-62b9f.css';
import '../../css/g/g1pqm2s4y.css';
import '../../css/k/kh7pbpbbp.css';
import '../../css/v/vru1a9bxa.css';
import '../../css/y/y8k399byy.css';
import '../../css/b/b-1_68bhs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xzy-62b9f"/><path class="g1pqm2s4y"/><path class="kh7pbpbbp"/><path class="vru1a9bxa"/><path class="y8k399byy"/><path class="b-1_68bhs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:microscope" {...props}></Icon>
